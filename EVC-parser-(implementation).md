# Source code

```c
/**
 * @brief Reconstruct NAL Unit from incomplete data
 *
 * @param[in]  s parser context
 * @param[in]  data pointer to the buffer containg new data for current NALU prefix
 * @param[in]  data_size amount of bytes to read from the input buffer
 * @param[out] nalu_prefix assembled NALU length
 * @param[in ] avctx codec context
 *
 * Assemble the NALU prefix storing NALU length if it has been split between 2 subsequent buffers (input chunks) incoming to the parser.
 * This is the case when the buffer size is not enough for the buffer to store the whole NAL unit prefix.
 * In this case, we have to get part of the prefix from the previous buffer and assemble it with the rest from the current buffer.
 * Then we'll be able to read NAL unit size.
 */
static int evc_assemble_nalu_prefix(AVCodecParserContext *s, const uint8_t *data, int data_size,
                                    uint8_t *nalu_prefix, AVCodecContext *avctx)
{
    EVCParserContext *ctx = s->priv_data;
    ParseContext     *pc = &ctx->pc;

    // 1. pc->buffer contains previously read bytes of NALU prefix
    // 2. buf contains the rest of NAL unit prefix bytes
    //
    // ~~~~~~~
    // EXAMPLE
    // ~~~~~~~
    //
    // In the following example we assumed that the number of already read NAL Unit prefix bytes is equal 1
    //
    // ----------
    // pc->buffer -> conatins already read bytes
    // ----------
    //              __ pc->index == 1
    //             |
    //             V
    // -------------------------------------------------------
    // |   0   |   1   |   2   |   3   |   4   | ... |   N   |
    // -------------------------------------------------------
    // |  0x00 |  0xXX |  0xXX |  0xXX |  0xXX | ... |  0xXX |
    // -------------------------------------------------------
    // |  PREF |       |       |       |       | ... |       |
    // -------------------------------------------------------
    //
    // ----------
    // buf -> contains newly read bytes
    // ----------
    // -------------------------------------------------------
    // |   0   |   1   |   2   |   3   |   4   | ... |   N   |
    // -------------------------------------------------------
    // |  0x00 |  0x00 |  0x3C |  0xXX |  0xXX | ... |  0xXX |
    // -------------------------------------------------------
    // |  PREF |  PREF |  PREF |       |       | ... |       |
    // -------------------------------------------------------
    //
    // ----------
    // nalu_prefix
    // ----------
    // ---------------------------------
    // |   0   |   1   |   2   |   3   |
    // ---------------------------------
    // |  0x00 |  0x00 |  0x00 |  0x3C |
    // ---------------------------------
    // | NALU LENGTH                   |
    // ---------------------------------
    // NAL Unit lenght =  60 (0x0000003C)
    //

    for (int i = 0; i < EVC_NALU_LENGTH_PREFIX_SIZE; i++) {
        if (i < pc->index)
            nalu_prefix[i] = pc->buffer[i];
        else
            nalu_prefix[i] = data[i - pc->index];
    }

    return 0;
}```
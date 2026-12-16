<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/z3_8ivfgl.css';
import '../../css/x/xaa0jzbrj.css';
import '../../css/b/bdnrrd8de.css';
import '../../css/f/ftkbbic3h.css';
import '../../css/l/ldligtf_n.css';
import '../../css/h/hbvq2fbiw.css';
import '../../css/s/sq7bcj_pd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="z3_8ivfgl"/><path class="wm-k xaa0jzbrj"/><path class="bdnrrd8de wm-a"/><path class="ftkbbic3h wm-s"/><path class="ldligtf_n wm-k"/><path class="hbvq2fbiw wm-a"/><path class="sq7bcj_pd wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:server-crash-sketch" /></template>

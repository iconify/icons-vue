<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/v551728la.css';
import '../../css/q/qcx47abem.css';
import '../../css/u/ukp8ekzzq.css';
import '../../css/g/g1txyqbtz.css';
import '../../css/a/aupku2b2r.css';
import '../../css/k/kji5gx7gc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="v551728la"/><path class="qcx47abem wm-a"/><path class="ukp8ekzzq wm-s"/><path class="g1txyqbtz wm-k"/><path class="aupku2b2r wm-a"/><path class="kji5gx7gc wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:screen-share-off-sketch" /></template>

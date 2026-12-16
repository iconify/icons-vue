<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zukm31azp.css';
import '../../css/h/hz6tcubhk.css';
import '../../css/i/iz4_h355c.css';
import '../../css/u/uw4_77bkt.css';
import '../../css/j/jc_eh3bdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wm-k zukm31azp"/><path class="hz6tcubhk wm-a"/><path class="iz4_h355c"/><circle class="uw4_77bkt wm-k"/><circle class="jc_eh3bdy wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:stroller" /></template>

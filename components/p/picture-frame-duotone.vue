<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/i/iw-35jbot.css';
import '../../css/s/smv_jcc8k.css';
import '../../css/g/g7faa2bnd.css';
import '../../css/j/jkrvnmp_j.css';
import '../../css/f/fvnh76buc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="iw-35jbot"/><path class="smv_jcc8k"/></g><path class="g7faa2bnd"/><path class="jkrvnmp_j"/><path class="fvnh76buc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:picture-frame-duotone" /></template>

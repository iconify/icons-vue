<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/i/iw-35jbot.css';
import '../../css/z/ziris6rkt.css';
import '../../css/s/snp96wbhv.css';
import '../../css/g/g7faa2bnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="iw-35jbot"/><path class="ziris6rkt"/></g><path class="snp96wbhv"/><path class="g7faa2bnd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:attach-square-duotone" /></template>

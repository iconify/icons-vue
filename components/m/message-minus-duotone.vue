<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/v/vx2-p1bjy.css';
import '../../css/f/f11w46boy.css';
import '../../css/e/e5zzp3bbe.css';
import '../../css/m/m-u_dnb3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="vx2-p1bjy"/><path class="f11w46boy"/></g><path class="e5zzp3bbe"/><path class="m-u_dnb3o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-minus-duotone" /></template>

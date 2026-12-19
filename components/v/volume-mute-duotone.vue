<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/k/kzl_yxbjj.css';
import '../../css/r/rhfmf6b3l.css';
import '../../css/t/twv3j4isz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="kzl_yxbjj"/><path class="rhfmf6b3l"/></g><path class="twv3j4isz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:volume-mute-duotone" /></template>

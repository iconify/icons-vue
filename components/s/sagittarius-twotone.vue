<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_oov6bpr.css';
import '../../css/k/k9yaaohqa.css';
import '../../css/f/ffuzi2s5g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l_oov6bpr"/><path class="k9yaaohqa"/><path class="ffuzi2s5g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sagittarius-twotone" /></template>

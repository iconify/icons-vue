<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xq_fx23tf.css';
import '../../css/s/sjt3-1y4v.css';
import '../../css/l/lra7arbiy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="xq_fx23tf"/><path class="sjt3-1y4v"/><path class="lra7arbiy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:vc-4x3" /></template>

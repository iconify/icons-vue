<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xlmz24b_r.css';
import '../../css/q/qr0xkeagi.css';
import '../../css/b/b5sk7cfnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xlmz24b_r"/><circle class="qr0xkeagi"/><path class="b5sk7cfnu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pufferfish" /></template>

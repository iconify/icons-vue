<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ez73racxa.css';
import '../../css/l/lzix2xxbz.css';
import '../../css/f/fwh7jejjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ez73racxa"/><circle class="lzix2xxbz"/><circle class="fwh7jejjh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:skateboard" /></template>

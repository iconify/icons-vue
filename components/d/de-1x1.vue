<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e1nhvobmk.css';
import '../../css/b/b3ohei4sn.css';
import '../../css/o/oipyclrof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="e1nhvobmk"/><path class="b3ohei4sn"/><path class="oipyclrof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:de-1x1" /></template>

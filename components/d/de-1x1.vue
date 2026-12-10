<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dpka80ssx.css';
import '../../css/f/fox9vr5aw.css';
import '../../css/o/oipyclrof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="dpka80ssx"/><path class="fox9vr5aw"/><path class="oipyclrof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:de-1x1" /></template>

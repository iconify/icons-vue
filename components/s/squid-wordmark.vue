<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nz9fu-upv.css';
import '../../css/g/git8t1byc.css';
import '../../css/m/memt187ms.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="nz9fu-upv"/><path class="git8t1byc"/><path class="memt187ms"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:squid-wordmark" /></template>

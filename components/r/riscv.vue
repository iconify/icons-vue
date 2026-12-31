<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vf-y34ueg.css';
import '../../css/q/qlty2hjpv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="vf-y34ueg"/><path class="qlty2hjpv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:riscv" /></template>

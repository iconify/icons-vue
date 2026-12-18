<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m4kib5dlv.css';
import '../../css/z/zccmtdbhd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m4kib5dlv"/><path class="zccmtdbhd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:copy-copied-contrast" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/se-x178ei.css';
import '../../css/c/cya0-hbjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="se-x178ei"/><path class="cya0-hbjh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-up-contrast" /></template>

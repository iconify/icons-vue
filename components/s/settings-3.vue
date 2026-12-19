<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o5xj_ubob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o5xj_ubob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:settings-3" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qwm28icot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qwm28icot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:model-lightweighting-2" /></template>

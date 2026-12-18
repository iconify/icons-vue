<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m0uyvgb5m.css';
import '../../css/y/y4cbqnbbv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m0uyvgb5m"/><path class="y4cbqnbbv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pin-duo-stroke" /></template>

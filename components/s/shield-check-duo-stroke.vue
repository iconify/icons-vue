<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v1fvvgbin.css';
import '../../css/c/c66uysbwe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v1fvvgbin"/><path class="c66uysbwe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shield-check-duo-stroke" /></template>

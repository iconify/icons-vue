<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oy5f4bcso.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oy5f4bcso"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shuffle" /></template>

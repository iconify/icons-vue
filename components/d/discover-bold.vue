<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ok3dmmowz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ok3dmmowz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:discover-bold" /></template>

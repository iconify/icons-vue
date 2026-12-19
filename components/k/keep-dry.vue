<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bg_l5lb3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bg_l5lb3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:keep-dry" /></template>

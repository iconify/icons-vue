<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n-f3bmeos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n-f3bmeos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cmake-logo" /></template>

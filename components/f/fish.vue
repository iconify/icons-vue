<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iin6xjk3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iin6xjk3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:fish" /></template>

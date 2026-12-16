<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v1nklcsyx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v1nklcsyx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:nginx-solid" /></template>

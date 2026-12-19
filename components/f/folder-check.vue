<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ke-brv35i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ke-brv35i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-check" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dxsqu3c9b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dxsqu3c9b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-file-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w_7go3bpc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="w_7go3bpc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:threads-solid" /></template>

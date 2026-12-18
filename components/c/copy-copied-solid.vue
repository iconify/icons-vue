<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xkd2s70gy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="xkd2s70gy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:copy-copied-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ckra2k-gg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ckra2k-gg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clipboard-list" /></template>

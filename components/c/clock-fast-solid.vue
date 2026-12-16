<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mhu7z1ban.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mhu7z1ban"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:clock-fast-solid" /></template>

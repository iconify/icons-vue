<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/flxtim63d.css';
import '../../css/x/xsvlo5liw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="flxtim63d"/><path class="xsvlo5liw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:photo-image-plus-solid" /></template>

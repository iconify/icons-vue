<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p32l5i89n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p32l5i89n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:render-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lee01gx0j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lee01gx0j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:id-card" /></template>

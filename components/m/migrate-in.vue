<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qlvsve9wy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qlvsve9wy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:migrate-in" /></template>

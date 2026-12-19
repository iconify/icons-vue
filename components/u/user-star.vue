<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m-db6v-mi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m-db6v-mi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-star" /></template>

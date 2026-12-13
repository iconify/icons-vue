<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tpw9kacux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tpw9kacux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:ticket" /></template>

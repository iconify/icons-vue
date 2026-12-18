<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vubp2wsmf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vubp2wsmf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shield-check" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vkxn7mwvc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vkxn7mwvc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:first-aid-solid" /></template>

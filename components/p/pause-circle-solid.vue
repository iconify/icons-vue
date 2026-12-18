<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/efzds3usc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="efzds3usc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pause-circle-solid" /></template>

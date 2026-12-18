<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h8fru0riv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h8fru0riv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bookmark-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h8hjy0bot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h8hjy0bot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:layer" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m1cth0b2c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m1cth0b2c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:mcp" /></template>

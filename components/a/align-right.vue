<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sj3spzebu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sj3spzebu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:align-right" /></template>

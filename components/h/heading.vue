<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lxp9k7bae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lxp9k7bae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:heading" /></template>

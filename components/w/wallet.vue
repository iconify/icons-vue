<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-pk9ybch.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l-pk9ybch"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:wallet" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pgvegjhzu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pgvegjhzu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codio-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fnhyn5bak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fnhyn5bak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sitepoint-logo-filled" /></template>

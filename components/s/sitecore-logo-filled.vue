<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mqe3vabbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mqe3vabbf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sitecore-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p58x7st3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p58x7st3i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:budibase-logo-filled" /></template>

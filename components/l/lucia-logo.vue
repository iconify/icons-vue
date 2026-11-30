<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mt_5svu7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mt_5svu7u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lucia-logo" /></template>

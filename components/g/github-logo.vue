<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/okg-_wbjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="okg-_wbjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:github-logo" /></template>

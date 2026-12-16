<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iayzt3b-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iayzt3b-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-sync-gloss" /></template>

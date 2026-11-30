<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/abhheil7q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="abhheil7q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:oceanbase-logo" /></template>

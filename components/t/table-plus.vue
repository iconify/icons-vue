<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/brpkbzbhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="brpkbzbhk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:table-plus" /></template>

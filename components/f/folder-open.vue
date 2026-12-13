<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gyxluw98p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gyxluw98p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:folder-open" /></template>

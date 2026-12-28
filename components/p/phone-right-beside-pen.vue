<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ya2qbu7os.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ya2qbu7os"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:phone-right-beside-pen" /></template>

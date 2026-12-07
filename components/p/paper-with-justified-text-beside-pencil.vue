<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/suq06abck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="suq06abck"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:paper-with-justified-text-beside-pencil" /></template>

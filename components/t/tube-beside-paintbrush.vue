<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eblhgxhtf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="eblhgxhtf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:tube-beside-paintbrush" /></template>

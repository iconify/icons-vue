<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jqtk-tbdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jqtk-tbdi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:angular-logo" /></template>

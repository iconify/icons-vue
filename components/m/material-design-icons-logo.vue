<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgpynm-xv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgpynm-xv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:material-design-icons-logo" /></template>

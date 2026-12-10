<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b5nzflehn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="b5nzflehn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clipboard-plus-light" /></template>

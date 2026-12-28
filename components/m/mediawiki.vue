<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dr8fs_bec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="dr8fs_bec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-icon-theme:mediawiki" /></template>

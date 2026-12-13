<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cnpa5sdvw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cnpa5sdvw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:search-sparkle" /></template>

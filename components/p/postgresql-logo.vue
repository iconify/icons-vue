<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j01lu-cnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j01lu-cnd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:postgresql-logo" /></template>

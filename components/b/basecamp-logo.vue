<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l216vrohf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l216vrohf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:basecamp-logo" /></template>

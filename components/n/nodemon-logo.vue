<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iavmk2r7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iavmk2r7g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nodemon-logo" /></template>

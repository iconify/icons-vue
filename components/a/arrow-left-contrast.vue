<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nufl4yb2f.css';
import '../../css/z/z7zy-h89y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nufl4yb2f"/><path class="z7zy-h89y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-left-contrast" /></template>

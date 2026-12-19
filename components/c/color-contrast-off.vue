<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b2qj4ceeu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b2qj4ceeu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:color-contrast-off" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r64ud6v8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r64ud6v8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:preact" /></template>

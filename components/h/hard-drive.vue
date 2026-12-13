<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j75yg9dkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j75yg9dkz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:hard-drive" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/akny_i7zi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="akny_i7zi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:antigravity" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nsxu1u0ld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nsxu1u0ld"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:rust" /></template>

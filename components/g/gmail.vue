<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oufo_-9-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oufo_-9-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:gmail" /></template>

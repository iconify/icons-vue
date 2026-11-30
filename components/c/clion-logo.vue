<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v8u0jbivf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v8u0jbivf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clion-logo" /></template>

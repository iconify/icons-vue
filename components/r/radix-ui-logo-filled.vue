<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jkpkpy6dx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jkpkpy6dx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:radix-ui-logo-filled" /></template>

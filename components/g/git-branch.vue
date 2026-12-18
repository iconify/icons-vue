<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kz4x5pbec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kz4x5pbec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:git-branch" /></template>

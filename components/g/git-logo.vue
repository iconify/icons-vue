<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kb8j_6gvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kb8j_6gvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-logo" /></template>

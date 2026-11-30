<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qmvb7b42e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qmvb7b42e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-storm-logo" /></template>

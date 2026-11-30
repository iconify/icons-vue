<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ktsjtrbzp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ktsjtrbzp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mongodb-logo-filled" /></template>

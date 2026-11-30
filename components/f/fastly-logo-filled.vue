<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b5h5v7zeu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b5h5v7zeu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fastly-logo-filled" /></template>

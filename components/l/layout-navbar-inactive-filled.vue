<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nx3cogbkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nx3cogbkq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:layout-navbar-inactive-filled" /></template>

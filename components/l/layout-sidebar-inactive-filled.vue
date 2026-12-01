<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a81b_bbwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a81b_bbwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:layout-sidebar-inactive-filled" /></template>

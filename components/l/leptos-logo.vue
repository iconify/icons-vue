<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n2h5pmb1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n2h5pmb1r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:leptos-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gr8gyq4jx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gr8gyq4jx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vagrant-logo" /></template>

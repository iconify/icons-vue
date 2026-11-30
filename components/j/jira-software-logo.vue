<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mawwuubns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mawwuubns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jira-software-logo" /></template>

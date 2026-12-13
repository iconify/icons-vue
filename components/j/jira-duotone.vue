<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f_0x38b4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f_0x38b4t primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:jira-duotone" /></template>

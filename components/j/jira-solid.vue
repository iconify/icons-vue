<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ejg_bnbcy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ejg_bnbcy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:jira-solid" /></template>

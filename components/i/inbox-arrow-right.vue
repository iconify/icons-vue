<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v7x7gqlsw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v7x7gqlsw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-arrow-right" /></template>

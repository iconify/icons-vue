<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nyktdesnb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nyktdesnb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:person-run" /></template>

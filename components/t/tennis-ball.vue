<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/au6-9dblw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="au6-9dblw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:tennis-ball" /></template>

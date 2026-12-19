<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j98n2edwk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j98n2edwk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-dashboard" /></template>

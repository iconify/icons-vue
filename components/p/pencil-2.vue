<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/svm6u3bsw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="svm6u3bsw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pencil-2" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qvz2w7xaz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qvz2w7xaz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bazel-logo-filled" /></template>

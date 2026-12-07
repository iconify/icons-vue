<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qklhygwwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="qklhygwwc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sign-on-post-with-base-plate" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jnnrej33n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jnnrej33n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:person-throw" /></template>

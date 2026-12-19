<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b545l-buz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="b545l-buz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:mastodon" /></template>

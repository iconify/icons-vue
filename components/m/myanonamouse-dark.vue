<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nu-4kv0cs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="nu-4kv0cs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:myanonamouse-dark" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zdc6ffbrw.css';
import '../../css/t/tb6ookb5e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="zdc6ffbrw"/><path class="tb6ookb5e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:maglane" /></template>

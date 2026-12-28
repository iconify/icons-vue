<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/brqy3ac2d.css';
import '../../css/y/y9omcfbum.css';
import '../../css/n/ns950nbwh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="brqy3ac2d"/><path class="y9omcfbum"/><path class="ns950nbwh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cg-4x3" /></template>

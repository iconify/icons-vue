<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j8np3-nsw.css';
import '../../css/b/byave2bcs.css';
import '../../css/m/mj3ia-aiz.css';
import '../../css/y/yvnjre16a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":60,"height":60};
const content = `<path class="j8np3-nsw"/><path class="byave2bcs"/><path class="mj3ia-aiz"/><path class="yvnjre16a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:pa11y" /></template>
